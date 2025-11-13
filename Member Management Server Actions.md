'use server';

import { ActionResponse } from '@/lib/utils';
import { revalidatePath } from 'next/cache';

// --- MOCK RBAC & PRISMA SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; 
const MOCK_USER_ID = 'mock-user-pk-A';
const MOCK_CELL_GROUP_ID = 'group-1'; // PK hanya bisa lihat/edit member di group-1

// Mock Data Store (In-Memory for Server Action Demo)
let mockPersons: { id: string, fullName: string, birthDate: Date }[] = [
    { id: 'person-1', fullName: 'Jane Smith PK', birthDate: new Date('1990-01-01') },
    { id: 'person-2', fullName: 'Budi Member A', birthDate: new Date('1995-05-15') },
    { id: 'person-3', fullName: 'Citra Member B', birthDate: new Date('2000-10-20') },
];
let mockMembers: { id: string, personId: string, cellGroupId: string, isRemoved: boolean }[] = [
    { id: 'member-1', personId: 'person-1', cellGroupId: 'group-1', isRemoved: false }, // PK juga member
    { id: 'member-2', personId: 'person-2', cellGroupId: 'group-1', isRemoved: false },
    { id: 'member-3', personId: 'person-3', cellGroupId: 'group-2', isRemoved: false }, // Group lain
];
let mockGroups: { id: string, name: string }[] = [
    { id: 'group-1', name: 'Komsel Pemuda A' },
    { id: 'group-2', name: 'Komsel Dewasa B' },
];

// Mock Prisma Client (Simulasi Logic Database)
const prisma = {
    person: {
        findMany: async (args: any) => mockPersons.map(p => ({ 
            ...p, 
            member: mockMembers.find(m => m.personId === p.id),
        })),
        create: async (args: any) => {
            const newPerson = { id: `person-${mockPersons.length + 1}`, ...args.data };
            mockPersons.push(newPerson);
            return newPerson;
        },
        update: async (args: any) => {
            const index = mockPersons.findIndex(p => p.id === args.where.id);
            if (index !== -1) {
                mockPersons[index] = { ...mockPersons[index], ...args.data };
                return mockPersons[index];
            }
            return null;
        },
    },
    cellGroupMember: {
        findUnique: async (args: any) => mockMembers.find(m => m.personId === args.where.personId),
        create: async (args: any) => {
            const newMember = { id: `member-${mockMembers.length + 1}`, ...args.data };
            mockMembers.push(newMember);
            return newMember;
        },
        update: async (args: any) => {
            const index = mockMembers.findIndex(m => m.id === args.where.id);
            if (index !== -1) {
                mockMembers[index] = { ...mockMembers[index], ...args.data };
                return mockMembers[index];
            }
            return null;
        },
    },
    cellGroup: {
        findMany: async (args: any) => mockGroups,
    },
    $transaction: async (cb: (prisma: any) => Promise<any>) => cb(prisma)
};
// ----------------------------------------------------------------------


// Server Action untuk CRUD Anggota (Person dan CellGroupMember)
export async function manageMemberAction(formData: FormData): Promise<ActionResponse> {
    const personId = formData.get('personId') as string | null;
    const memberId = formData.get('memberId') as string | null;
    const fullName = formData.get('fullName') as string;
    const birthDateStr = formData.get('birthDate') as string;
    const cellGroupId = formData.get('cellGroupId') as string | null;
    const isRemoved = formData.get('isRemoved') === 'on';

    const birthDate = birthDateStr ? new Date(birthDateStr) : null;

    if (!fullName || !cellGroupId) {
        return { error: 'Nama Lengkap dan Kelompok Sel wajib diisi.' };
    }
    
    try {
        await prisma.$transaction(async (tx) => {
            let person;
            let member;
            
            if (personId) {
                // M-1: PK hanya bisa edit data Anggota di Komselnya sendiri
                if (MOCK_USER_ROLE === 'PK') {
                    const existingMember = await tx.cellGroupMember.findUnique({ where: { personId } });
                    if (existingMember?.cellGroupId !== MOCK_CELL_GROUP_ID) {
                        throw new Error('PK hanya dapat mengedit anggota di Komselnya.');
                    }
                    
                    // PK tidak bisa mengubah cellGroupId
                    if (existingMember.cellGroupId !== cellGroupId) {
                         throw new Error('PK tidak diizinkan mengubah Kelompok Sel Anggota.');
                    }
                }
                
                // Update Person
                person = await tx.person.update({
                    where: { id: personId },
                    data: { fullName, birthDate },
                });
                
                // Update atau Create CellGroupMember
                if (memberId) {
                     // Update Member (hanya Admin yang bisa update cellGroupId)
                    member = await tx.cellGroupMember.update({
                        where: { id: memberId },
                        data: { 
                            cellGroupId: MOCK_USER_ROLE === 'Admin' ? cellGroupId : undefined, // Hanya Admin bisa ganti
                            isRemoved: MOCK_USER_ROLE === 'Admin' ? isRemoved : undefined, // Hanya Admin bisa ganti
                        },
                    });
                } else {
                    // Jika Person sudah ada tapi belum jadi Member, buat Member baru
                    member = await tx.cellGroupMember.create({
                        data: { personId: person.id, cellGroupId, isRemoved: false },
                    });
                }

            } else {
                // Create New Person
                person = await tx.person.create({
                    data: { fullName, birthDate },
                });

                // Create CellGroupMember
                member = await tx.cellGroupMember.create({
                    data: { personId: person.id, cellGroupId, isRemoved: false },
                });
            }
        });

        revalidatePath('/members');
        return { success: personId ? 'Data Anggota berhasil diperbarui.' : 'Anggota baru berhasil ditambahkan.' };

    } catch (error) {
        const errorMessage = error instanceof Error ? error.message : 'Gagal memproses Anggota. Coba lagi.';
        console.error('Error managing member:', error);
        return { error: errorMessage };
    }
}

// Server Side Fetch untuk Halaman Member
export async function fetchMembers() {
    // Implementasi filter untuk PK: PK hanya melihat Anggota di Komselnya sendiri.
    const whereClause = MOCK_USER_ROLE === 'PK' ? { member: { cellGroupId: MOCK_CELL_GROUP_ID } } : undefined;
    
    try {
        const persons = await prisma.person.findMany({ 
            where: whereClause,
            // include: { member: { include: { cellGroup: true } } } // Simulasi include
        });
        
        const groupOptions = await prisma.cellGroup.findMany({});
        
        // Memformat data untuk Client Component
        const membersData = persons
            .filter((p: any) => p.member) // Hanya tampilkan yang sudah jadi member
            .map((p: any) => ({
                id: p.id,
                fullName: p.fullName,
                birthDate: p.birthDate,
                memberId: p.member.id,
                cellGroupId: p.member.cellGroupId,
                cellGroupName: mockGroups.find(g => g.id === p.member.cellGroupId)?.name || 'N/A',
                isRemoved: p.member.isRemoved,
            }));
        
        return { membersData, groupOptions };
    } catch (error) {
        console.error('Error fetching members:', error);
        return { membersData: [], groupOptions: [] };
    }
}
