'use server';

import { ActionResponse } from '@/lib/utils';
import { revalidatePath } from 'next/cache';

// --- MOCK RBAC & PRISMA SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; 
const MOCK_USER_ID = 'mock-user-pk-A';
const MOCK_CELL_GROUP_ID = 'cell-group-A';

// Mock Data Store (In-Memory for Server Action Demo)
let mockGroups: { id: string, name: string, leaderId: string | null }[] = [
    { id: 'group-1', name: 'Komsel Pemuda A', leaderId: 'leader-1' },
    { id: 'group-2', name: 'Komsel Dewasa B', leaderId: null },
];
let mockUsers: { id: string, personId: string, role: Role, cellGroupId: string | null }[] = [
    { id: 'user-admin', personId: 'person-admin', role: 'Admin', cellGroupId: null },
    { id: 'leader-1', personId: 'person-1', role: 'PK', cellGroupId: 'group-1' },
    { id: 'user-normal', personId: 'person-2', role: 'PK', cellGroupId: 'group-2' },
];
let mockPersons: { id: string, fullName: string }[] = [
    { id: 'person-admin', fullName: 'John Doe Admin' },
    { id: 'person-1', fullName: 'Jane Smith PK' },
    { id: 'person-2', fullName: 'Budi Member' },
];

// Mock Prisma Client (Simulasi Logic Database)
const prisma = {
    user: {
        update: async (args: any) => {
            const index = mockUsers.findIndex(u => u.id === args.where.id);
            if (index !== -1) {
                mockUsers[index] = { ...mockUsers[index], ...args.data };
                return mockUsers[index];
            }
            return null;
        },
        findMany: async (args: any) => {
            return mockUsers.map(u => ({ ...u, person: mockPersons.find(p => p.id === u.personId) }));
        }
    },
    cellGroup: {
        findMany: async (args: any) => {
            let groups = mockGroups;
            if (args?.where?.id) {
                groups = groups.filter(g => g.id === args.where.id);
            }
            return groups.map(g => ({ ...g, leader: mockUsers.find(u => u.id === g.leaderId)?.person }));
        },
        findUnique: async (args: any) => mockGroups.find(g => g.id === args.where.id),
        create: async (args: any) => {
            const newGroup = { id: `group-${mockGroups.length + 1}`, ...args.data };
            mockGroups.push(newGroup);
            return newGroup;
        },
        update: async (args: any) => {
            const index = mockGroups.findIndex(g => g.id === args.where.id);
            if (index !== -1) {
                mockGroups[index] = { ...mockGroups[index], ...args.data };
                return mockGroups[index];
            }
            return null;
        },
        delete: async (args: any) => {
            const index = mockGroups.findIndex(g => g.id === args.where.id);
            if (index !== -1) {
                const deletedGroup = mockGroups.splice(index, 1)[0];
                return deletedGroup;
            }
            return null;
        }
    },
    $transaction: async (cb: (prisma: any) => Promise<any>) => cb(prisma)
};
// ----------------------------------------------------------------------


// Server Action untuk CRUD Kelompok Sel
export async function manageGroupAction(formData: FormData): Promise<ActionResponse> {
    const id = formData.get('id') as string | null;
    const name = formData.get('name') as string;
    const leaderId = formData.get('leaderId') as string | null;

    if (MOCK_USER_ROLE !== 'Admin') {
        return { error: 'Akses Ditolak. Hanya Admin yang dapat mengelola Kelompok Sel.' };
    }

    if (!name) {
        return { error: 'Nama kelompok sel wajib diisi.' };
    }

    try {
        await prisma.$transaction(async (tx) => {
            let group;
            
            if (id) {
                // Update Group
                group = await tx.cellGroup.update({
                    where: { id },
                    data: { name, leaderId: leaderId || null },
                });
                
                // Jika leaderId berubah/dihapus, update User role
                if (leaderId) {
                    // Set leader baru sebagai PK dan cellGroupId
                    await tx.user.update({
                        where: { id: leaderId },
                        data: { role: 'PK', cellGroupId: group.id },
                    });
                }
                
                // Logic tambahan untuk menghapus role PK dari leader lama (jika ada, di-mocked)
                // Di sini kita asumsikan leader lama akan otomatis ter-update saat user leader baru di set.

            } else {
                // Create Group
                group = await tx.cellGroup.create({
                    data: { name, leaderId: leaderId || null },
                });

                // Set leader baru sebagai PK dan cellGroupId
                if (leaderId) {
                    await tx.user.update({
                        where: { id: leaderId },
                        data: { role: 'PK', cellGroupId: group.id },
                    });
                }
            }
        });

        revalidatePath('/groups');
        return { success: id ? 'Kelompok Sel berhasil diperbarui.' : 'Kelompok Sel baru berhasil ditambahkan.' };

    } catch (error) {
        console.error('Error managing group:', error);
        return { error: 'Gagal memproses Kelompok Sel. Coba lagi.' };
    }
}

// Server Action untuk Delete (Opsional, tapi penting)
export async function deleteGroupAction(formData: FormData): Promise<ActionResponse> {
    const id = formData.get('id') as string;
    
    if (MOCK_USER_ROLE !== 'Admin') {
        return { error: 'Akses Ditolak. Hanya Admin yang dapat menghapus Kelompok Sel.' };
    }

    if (!id) {
        return { error: 'ID Kelompok Sel tidak ditemukan.' };
    }

    try {
        // Hapus Group
        await prisma.cellGroup.delete({ where: { id } });

        // TODO: Dalam implementasi nyata, harus menghapus semua CellGroupMember dan CellGroupSchedule terkait.
        // Juga, PK yang memimpin group ini harus di-reset role/cellGroupId-nya.
        
        revalidatePath('/groups');
        return { success: 'Kelompok Sel berhasil dihapus.' };
    } catch (error) {
        console.error('Error deleting group:', error);
        return { error: 'Gagal menghapus Kelompok Sel. Pastikan tidak ada anggota aktif terkait.' };
    }
}

// Server Side Fetch untuk Halaman Group
export async function fetchGroups() {
    // Implementasi filter untuk PK: PK hanya melihat Komselnya sendiri.
    const whereClause = MOCK_USER_ROLE === 'PK' ? { id: MOCK_CELL_GROUP_ID } : undefined;
    
    try {
        const groups = await prisma.cellGroup.findMany({ 
            where: whereClause,
            // include: { leader: { select: { person: true } } } // Simulasi include
        });
        
        // Simulasi data leaders untuk GroupForm (hanya Person dengan User.role PK/Admin)
        const leaderCandidates = await prisma.user.findMany({
            // where: { role: { in: ['Admin', 'PK'] } } // Batasi hanya user tertentu
        });
        
        const leaderOptions = leaderCandidates.map((u: any) => ({
            id: u.id,
            fullName: u.person.fullName,
        }));
        
        return { groups, leaderOptions };
    } catch (error) {
        console.error('Error fetching groups:', error);
        return { groups: [], leaderOptions: [] };
    }
}
